<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bq58g_b9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bq58g_b9j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-user-corner" /></template>
