<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dhk_49s_j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dhk_49s_j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone-plus" /></template>
