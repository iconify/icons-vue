<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tkkbn6btw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tkkbn6btw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sidebar-top-close" /></template>
