<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l5n295b8s.css';
import '../../css/r/rxr7k3blo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="l5n295b8s"/><path class="rxr7k3blo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:floppy-duo-solid" /></template>
