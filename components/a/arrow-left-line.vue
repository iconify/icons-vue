<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n_fgz7_gk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n_fgz7_gk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-left-line" /></template>
