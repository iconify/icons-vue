<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bcfx9acgw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bcfx9acgw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:confirm" /></template>
