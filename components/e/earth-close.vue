<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fjk5dn00a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fjk5dn00a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-close" /></template>
