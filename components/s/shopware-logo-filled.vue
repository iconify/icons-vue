<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq3d2pbmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eq3d2pbmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shopware-logo-filled" /></template>
