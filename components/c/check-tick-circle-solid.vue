<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luaxaibsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="luaxaibsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-circle-solid" /></template>
