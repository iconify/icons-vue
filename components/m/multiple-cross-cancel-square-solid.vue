<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/owdb7eosx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="owdb7eosx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel-square-solid" /></template>
