<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jgqxesb3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jgqxesb3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-open-2" /></template>
