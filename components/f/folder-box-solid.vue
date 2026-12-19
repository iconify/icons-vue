<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t03j2ig1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t03j2ig1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:folder-box-solid" /></template>
