#include "ShapeResultFormatter.h"

// 格式化单个数值为保留3位小数的字符串
std::string ShapeResultFormatter::formatNumber(double value) {
    std::stringstream ss;
    ss << std::fixed << std::setprecision(3) << value;
    return ss.str();
}

// 格式化结果为字符串
std::string ShapeResultFormatter::formatResult(const std::string& shapeType, 
                                              const std::vector<double>& dimensions, 
                                              double area) {
    std::stringstream result;
    
    // 图形类型
    result << "图形类型: " << shapeType << "\n";
    
    // 输入的长度信息
    result << "输入长度(厘米): ";
    for (size_t i = 0; i < dimensions.size(); ++i) {
        result << formatNumber(dimensions[i]);
        if (i != dimensions.size() - 1) {
            result << ", ";
        }
    }
    result << "\n";
    
    // 计算得到的面积
    result << "面积(平方厘米): " << formatNumber(area) << "\n";
    
    return result.str();
}

// 格式化并显示结果
void ShapeResultFormatter::displayResult(const std::string& shapeType, 
                                        const std::vector<double>& dimensions, 
                                        double area) {
    // 先格式化，再输出到控制台
    std::cout << formatResult(shapeType, dimensions, area) << std::endl;
}