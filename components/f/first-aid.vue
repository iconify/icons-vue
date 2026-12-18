<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/thdh8-btc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="thdh8-btc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:first-aid" /></template>
