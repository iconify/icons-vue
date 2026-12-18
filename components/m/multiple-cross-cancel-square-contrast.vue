<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gew-8acxd.css';
import '../../css/d/d2ywa2ivf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gew-8acxd"/><path class="d2ywa2ivf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel-square-contrast" /></template>
