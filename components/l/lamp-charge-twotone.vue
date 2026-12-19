<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dbrlx4buh.css';
import '../../css/z/zpqjvyjjs.css';
import '../../css/o/ohz1ypbli.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dbrlx4buh"/><path class="zpqjvyjjs"/><path class="ohz1ypbli"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lamp-charge-twotone" /></template>
