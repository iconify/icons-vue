<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kwsscpb6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kwsscpb6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shield-check" /></template>
