<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jqvn0qugi.css';
import '../../css/g/g1mw3gnny.css';
import '../../css/h/hjoo1ec2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jqvn0qugi"/><path class="g1mw3gnny"/><path class="hjoo1ec2y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-circle-bulk" /></template>
