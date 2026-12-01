<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ks5-gh8jv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ks5-gh8jv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:utility-trailer-solid" /></template>
