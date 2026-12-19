<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ikd50l1ct.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cc7yghivm.css';
import '../../css/y/y0j8ap6bi.css';
import '../../css/k/kc4ex-tvy.css';
import '../../css/c/c8hjknb3e.css';
import '../../css/v/vva2vqb5i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ikd50l1ct secondary"/><g class="dt0cm9dhy primary"><path class="cc7yghivm"/><path class="y0j8ap6bi"/><path class="kc4ex-tvy"/><path class="c8hjknb3e"/><path class="vva2vqb5i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:git-branch-off-duo" /></template>
