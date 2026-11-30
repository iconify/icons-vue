<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hohfx4bdl.css';
import '../../css/e/eb9kw9b8c.css';
import '../../css/r/roctp5i7i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hohfx4bdl"/><path class="eb9kw9b8c"/><path class="roctp5i7i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:turkish-lira" /></template>
