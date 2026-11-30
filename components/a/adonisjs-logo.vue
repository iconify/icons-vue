<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b5j2pikgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b5j2pikgm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:adonisjs-logo" /></template>
