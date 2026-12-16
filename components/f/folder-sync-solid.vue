<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qdf4uhb6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qdf4uhb6v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-sync-solid" /></template>
