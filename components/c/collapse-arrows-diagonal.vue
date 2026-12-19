<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bmf4x9dex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bmf4x9dex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-arrows-diagonal" /></template>
