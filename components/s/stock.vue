<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cv395_zka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cv395_zka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stock" /></template>
