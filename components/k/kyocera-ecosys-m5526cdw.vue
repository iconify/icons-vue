<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r4qqn8bah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r4qqn8bah"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:kyocera-ecosys-m5526cdw" /></template>
