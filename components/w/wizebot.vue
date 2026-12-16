<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hot_u2bxm.css';
import '../../css/n/n1mjunbsu.css';
import '../../css/a/ajli--bco.css';
import '../../css/y/yzou8kbog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":145,"height":145,"left":-0.8,"top":0.1};
const content = `<path class="hot_u2bxm"/><g class="n1mjunbsu"><circle class="ajli--bco"/><path class="yzou8kbog"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:wizebot" /></template>
