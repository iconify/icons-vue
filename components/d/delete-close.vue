<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vlw49pblk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vlw49pblk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:delete-close" /></template>
