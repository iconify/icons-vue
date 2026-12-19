<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/knox2hwdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="knox2hwdh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:airplane" /></template>
