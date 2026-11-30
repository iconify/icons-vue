<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xnolnxkqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xnolnxkqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vuejs-logo" /></template>
