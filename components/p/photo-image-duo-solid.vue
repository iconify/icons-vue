<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e8mlihbci.css';
import '../../css/n/no5pa-b4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e8mlihbci"/><path clip-rule="evenodd" class="no5pa-b4b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image-duo-solid" /></template>
