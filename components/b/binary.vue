<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lsa4g9bda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lsa4g9bda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:binary" /></template>
