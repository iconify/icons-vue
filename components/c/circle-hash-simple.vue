<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/od5nttt2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="od5nttt2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-hash-simple" /></template>
