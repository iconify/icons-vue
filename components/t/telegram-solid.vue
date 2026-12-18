<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zarcili2p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zarcili2p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:telegram-solid" /></template>
