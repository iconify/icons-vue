<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2psve9zx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2psve9zx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-dots-lines-horiz" /></template>
