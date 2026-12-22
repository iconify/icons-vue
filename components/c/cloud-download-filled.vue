<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nyxid_5do.css';
import '../../css/y/ypy968biv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nyxid_5do"/><path class="ypy968biv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:cloud-download-filled" /></template>
