<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zwkgzssda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zwkgzssda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-arrow-up" /></template>
