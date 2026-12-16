<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h3lh_yb6x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h3lh_yb6x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:video-user-solid" /></template>
