<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fc177ob0g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="fc177ob0g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:book-in-slot" /></template>
