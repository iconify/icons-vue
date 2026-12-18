<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nkp-58b8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nkp-58b8l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-down-solid" /></template>
