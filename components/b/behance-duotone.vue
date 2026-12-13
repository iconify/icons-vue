<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdvc7db2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdvc7db2n primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:behance-duotone" /></template>
