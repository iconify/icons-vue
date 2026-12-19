<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hi73tta4o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hi73tta4o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:radio" /></template>
