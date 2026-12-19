<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pma-s9b8o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pma-s9b8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-wifi" /></template>
