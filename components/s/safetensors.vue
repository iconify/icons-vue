<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynbjbz30f.css';
import '../../css/r/rw9gvcbmy.css';
import '../../css/z/zy-_e1rgw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="ynbjbz30f"/><path class="rw9gvcbmy"/><path class="zy-_e1rgw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-icon-theme:safetensors" /></template>
