#include <bits/stdc++.h>
#include <boost/multiprecision/cpp_int.hpp>
using namespace std;
using namespace boost::multiprecision;

// Convert string in base-n to decimal (works up to base 16, extendable if needed)
cpp_int convertToDecimal(const string &value, int base) {
    cpp_int result = 0;
    for (char c : value) {
        int digit;
        if (c >= '0' && c <= '9') digit = c - '0';
        else if (c >= 'a' && c <= 'z') digit = 10 + (c - 'a');
        else if (c >= 'A' && c <= 'Z') digit = 10 + (c - 'A');
        else throw invalid_argument("Invalid digit in number");
        result = result * base + digit;
    }
    return result;
}

// Build polynomial coefficients from roots
vector<cpp_int> constructPolynomial(const vector<cpp_int>& roots, int k) {
    vector<cpp_int> coeff = {1}; // start with polynomial = 1
    for (int i = 0; i < k; i++) {
        vector<cpp_int> newCoeff(coeff.size() + 1, 0);
        for (int j = 0; j < coeff.size(); j++) {
            newCoeff[j] += coeff[j];              // term with x
            newCoeff[j+1] -= coeff[j] * roots[i]; // term with (-root)
        }
        coeff = newCoeff;
    }
    return coeff;
}

int main() {
    // ---------------- Test Case 1 ----------------
    {
        int n = 4, k = 3;
        vector<pair<int,string>> raw = {
            {10,"4"}, {2,"111"}, {10,"12"}, {4,"213"}
        };

        vector<cpp_int> roots;
        for (auto &p : raw) {
            roots.push_back(convertToDecimal(p.second, p.first));
        }

        vector<cpp_int> coeff = constructPolynomial(roots, k);

        cout << "===== Test Case 1 =====" << endl;
        cout << "Polynomial coefficients:" << endl;
        for (auto c : coeff) cout << c << " ";
        cout << endl << endl;
    }

    // ---------------- Test Case 2 ----------------
    {
        int n = 10, k = 7;
        vector<pair<int,string>> raw = {
            {6,"13444211440455345511"},
            {15,"aed7015a346d635"},
            {15,"6aeeb69631c227c"},
            {16,"e1b5e05623d881f"},
            {8,"316034514573652620673"},
            {3,"2122212201122002221120200210011020220200"},
            {3,"20120221122211000100210021102001201112121"},
            {6,"20220554335330240002224253"},
            {12,"45153788322a1255483"},
            {7,"1101613130313526312514143"}
        };

        vector<cpp_int> roots;
        for (auto &p : raw) {
            roots.push_back(convertToDecimal(p.second, p.first));
        }

        vector<cpp_int> coeff = constructPolynomial(roots, k);

        cout << "===== Test Case 2 =====" << endl;
        cout << "Polynomial coefficients:" << endl;
        for (auto c : coeff) cout << c << endl;
        cout << endl;
    }

    return 0;
}
