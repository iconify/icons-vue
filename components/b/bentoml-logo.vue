<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/urvpb3sdv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="urvpb3sdv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bentoml-logo" /></template>
