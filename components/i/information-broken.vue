<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/or7u8s1fm.css';
import '../../css/z/zobcg4b9d.css';
import '../../css/k/k5onilbum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="or7u8s1fm"/><path class="zobcg4b9d"/><path class="k5onilbum"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:information-broken" /></template>
