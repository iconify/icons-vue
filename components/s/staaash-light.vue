<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nu3ezu-sm.css';
import '../../css/n/n9yl5cjzx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="nu3ezu-sm"/><path class="n9yl5cjzx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:staaash-light" /></template>
