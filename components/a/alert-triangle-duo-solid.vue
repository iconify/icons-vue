<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzbrkzbed.css';
import '../../css/z/z1kt05m3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zzbrkzbed"/><path class="z1kt05m3v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alert-triangle-duo-solid" /></template>
