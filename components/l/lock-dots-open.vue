<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hck361r-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hck361r-r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lock-dots-open" /></template>
