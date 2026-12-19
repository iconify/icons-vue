<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n6s173b8s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n6s173b8s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-euro" /></template>
