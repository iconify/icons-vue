<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vyhvrm_zt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vyhvrm_zt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-a-solid" /></template>
