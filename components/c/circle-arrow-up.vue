<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/x/xvqz3mbzl.css';
import '../../css/f/fsy3xcpld.css';
import '../../css/j/j81f0nbeb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="xvqz3mbzl"/><path class="fsy3xcpld"/><path class="j81f0nbeb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:circle-arrow-up" /></template>
