<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n3zdvll9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n3zdvll9j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:maas-logo" /></template>
