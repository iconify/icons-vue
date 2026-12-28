<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pk25pv9vi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pk25pv9vi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-arrow-down-right-exit" /></template>
