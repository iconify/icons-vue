<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dgz368btd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dgz368btd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:invite" /></template>
