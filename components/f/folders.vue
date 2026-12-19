<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hab2fsbtv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hab2fsbtv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folders" /></template>
