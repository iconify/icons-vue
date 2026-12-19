<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kzt_h2jsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kzt_h2jsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-key" /></template>
