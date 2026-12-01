<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xegamabas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xegamabas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-sad-dizzy-filled" /></template>
