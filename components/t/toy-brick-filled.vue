<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nm_dz4bcl.css';
import '../../css/b/bthvj9bon.css';
import '../../css/j/j2ei2paef.css';
import '../../css/w/w95r68bxu.css';
import '../../css/t/tlsdr7tyi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nm_dz4bcl"/><path class="bthvj9bon"/><path class="j2ei2paef"/><path class="w95r68bxu"/><path class="tlsdr7tyi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:toy-brick-filled" /></template>
