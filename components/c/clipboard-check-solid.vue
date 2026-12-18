<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bces06anm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="bces06anm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clipboard-check-solid" /></template>
