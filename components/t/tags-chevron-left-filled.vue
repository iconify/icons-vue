<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yqi4z0t2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yqi4z0t2n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:tags-chevron-left-filled" /></template>
