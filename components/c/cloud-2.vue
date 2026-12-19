<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pw2gz8o-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pw2gz8o-w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-2" /></template>
