<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g-qygxciy.css';
import '../../css/b/bk4mul-jg.css';
import '../../css/u/u-m-3lbgd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g-qygxciy"/><path class="bk4mul-jg"/><path class="u-m-3lbgd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:polkadot-dot-broken" /></template>
