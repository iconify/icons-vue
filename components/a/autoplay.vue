<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s1_tlernm.css';
import '../../css/s/s368qvblr.css';
import '../../css/u/urc3cegrj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s1_tlernm"/><circle class="s368qvblr"/><path class="urc3cegrj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:autoplay" /></template>
