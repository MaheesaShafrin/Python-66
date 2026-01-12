# Python-66
Python program to display all integers within the range 100-200 whose sum of digits is an even number
for i in range(100, 200):
    num = i
    total = 0

    while num != 0:
        digit = num % 10
        total = total + digit
        num = num // 10

    if total % 2 == 0:
        print(i)

Output:

101
103
105
107
109
110
112
114
116
118
121
123
125
127
129
130
132
134
136
138
141
143
145
147
149
150
152
154
156
158
161
163
165
167
169
170
172
174
176
178
181
183
185
187
189
190
192
194
196
198
