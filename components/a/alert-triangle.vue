<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/efeou_boc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="efeou_boc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alert-triangle" /></template>
