<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p_nfk8b5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p_nfk8b5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loader-11" /></template>
