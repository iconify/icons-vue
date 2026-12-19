<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dobwer0id.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dobwer0id"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heading-1" /></template>
