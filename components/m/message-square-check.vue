<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uf4rp_ulo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uf4rp_ulo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-check" /></template>
