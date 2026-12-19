<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f_k2hnbeq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f_k2hnbeq primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:tide-falling-duotone" /></template>
