<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p80d1ib6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p80d1ib6z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:heart-handshake" /></template>
