<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zmbpf0bgs.css';
import '../../css/z/z3w-7o2kp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zmbpf0bgs"/><path class="z3w-7o2kp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clipboard-check-contrast" /></template>
