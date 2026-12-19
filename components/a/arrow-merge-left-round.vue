<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cj6fm1bpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cj6fm1bpa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-merge-left-round" /></template>
