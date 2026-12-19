<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bglt3-brn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bglt3-brn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-horiz" /></template>
