<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a7k3a-ixd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a7k3a-ixd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cloud-sun-bolt" /></template>
