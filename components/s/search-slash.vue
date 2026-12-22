<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/c/ch3g20bbn.css';
import '../../css/u/u7hiicc5d.css';
import '../../css/q/qzmh4pbso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ch3g20bbn"/><path class="u7hiicc5d"/><path class="qzmh4pbso"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:search-slash" /></template>
