<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w_jv18clx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w_jv18clx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-down-solid" /></template>
