<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/npzmuzeuy.css';
import '../../css/x/xgzol_oxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="npzmuzeuy"/><path class="xgzol_oxo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lightning-thunder-electric-on-contrast" /></template>
