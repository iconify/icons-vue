<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jrjc9sbre.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jrjc9sbre"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:live-photo" /></template>
