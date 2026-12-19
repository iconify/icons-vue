<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwtkxbc_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwtkxbc_g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-left-2-twotone" /></template>
