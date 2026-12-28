<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kdglsr0ze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kdglsr0ze"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-horizontal-distribute-end" /></template>
