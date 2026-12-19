<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fg4t7bcir.css';
import '../../css/c/cr377tu4x.css';
import '../../css/g/gx8eoubpf.css';
import '../../css/k/k5onilbum.css';
import '../../css/p/pl4zu9_2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fg4t7bcir"/><path class="cr377tu4x"/><path class="gx8eoubpf"/><path class="k5onilbum"/><path class="pl4zu9_2x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lock-2-broken" /></template>
