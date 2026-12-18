<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pgy6ufb7n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pgy6ufb7n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:video-settings" /></template>
