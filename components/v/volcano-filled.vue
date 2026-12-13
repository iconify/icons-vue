<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/om4lerbvv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="om4lerbvv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:volcano-filled" /></template>
