<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vva5c0b_b.css';
import '../../css/v/v4n8fq-me.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vva5c0b_b"/><path class="v4n8fq-me"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:file-02-contrast" /></template>
