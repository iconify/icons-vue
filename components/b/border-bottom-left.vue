<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pwya_fh6t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pwya_fh6t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-bottom-left" /></template>
