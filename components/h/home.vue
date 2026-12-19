<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pneau_mgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pneau_mgp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home" /></template>
