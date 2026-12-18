<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tp0dtn-el.css';
import '../../css/k/k-6s3obsz.css';
import '../../css/f/f2wru62-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tp0dtn-el"/><rect class="k-6s3obsz"/><path class="f2wru62-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lantern" /></template>
