<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a1tg92b5t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a1tg92b5t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-left" /></template>
