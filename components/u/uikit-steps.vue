<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w3zk2kb-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w3zk2kb-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-steps" /></template>
