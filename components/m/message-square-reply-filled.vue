<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yibqi4b2i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="yibqi4b2i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:message-square-reply-filled" /></template>
