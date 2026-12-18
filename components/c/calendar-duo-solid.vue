<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y90l3ubmy.css';
import '../../css/x/xsahmv0bi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y90l3ubmy"/><path class="xsahmv0bi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-duo-solid" /></template>
