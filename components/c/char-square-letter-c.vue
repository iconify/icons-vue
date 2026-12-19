<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kc9hxvrxs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kc9hxvrxs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-c" /></template>
