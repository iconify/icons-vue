<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b64p4ebgd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b64p4ebgd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:whatsapp" /></template>
