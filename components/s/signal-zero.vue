<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9mp-8blo.css';
import '../../css/s/s86otnp9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9mp-8blo wm-shadow"/><path class="s86otnp9a wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-pastel:signal-zero" /></template>
