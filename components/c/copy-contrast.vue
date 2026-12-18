<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m4kib5dlv.css';
import '../../css/f/fe1v4pbdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m4kib5dlv"/><path class="fe1v4pbdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy-contrast" /></template>
