<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iheb-ybeb.css';
import '../../css/s/sii53yb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iheb-ybeb"/><path class="sii53yb0v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:mic-on-duo-solid" /></template>
