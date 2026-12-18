<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j788r5bsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="j788r5bsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:battery-three-cell-solid" /></template>
