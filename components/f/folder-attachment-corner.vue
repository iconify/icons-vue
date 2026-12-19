<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vp2mgqo3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vp2mgqo3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-attachment-corner" /></template>
