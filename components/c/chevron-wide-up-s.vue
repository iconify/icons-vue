<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ucj2j5bxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ucj2j5bxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-up-s" /></template>
