<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ti5sz5blv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ti5sz5blv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:double-chevron-up" /></template>
