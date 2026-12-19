<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcukwybum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcukwybum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-arrow-up-left" /></template>
