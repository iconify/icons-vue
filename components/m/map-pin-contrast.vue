<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lyl7xhb3m.css';
import '../../css/l/ljbu_wbfl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lyl7xhb3m"/><path class="ljbu_wbfl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map-pin-contrast" /></template>
